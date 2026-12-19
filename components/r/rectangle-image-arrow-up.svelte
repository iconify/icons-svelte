<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o29eu_f-k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o29eu_f-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-image-arrow-up" {...props}></Icon>
