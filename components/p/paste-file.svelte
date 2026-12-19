<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wvmi81bnc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wvmi81bnc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:paste-file" {...props}></Icon>
