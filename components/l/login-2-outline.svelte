<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/e3cjk6bzz.css';
import '../../css/i/ihpn8ek8a.css';
import '../../css/u/uyzfcrbnn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e3cjk6bzz"/><path class="ihpn8ek8a"/><path class="uyzfcrbnn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:login-2-outline" {...props}></Icon>
