<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/botbf4vbk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="botbf4vbk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-down-broken" {...props}></Icon>
