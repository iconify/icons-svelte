<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xd_cw2bgm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xd_cw2bgm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:moon-waning-quarter" {...props}></Icon>
