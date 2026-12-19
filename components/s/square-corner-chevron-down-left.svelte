<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dgq39tbiw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dgq39tbiw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-corner-chevron-down-left" {...props}></Icon>
