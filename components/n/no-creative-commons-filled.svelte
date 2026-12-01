<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hwbex_brh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hwbex_brh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:no-creative-commons-filled" {...props}></Icon>
