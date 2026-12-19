<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dniti_plu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dniti_plu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:price-tag" {...props}></Icon>
