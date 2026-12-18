<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yf_5hkprd.css';
import '../../css/y/ydmtvjnyw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yf_5hkprd"/><path class="ydmtvjnyw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:phone-contrast" {...props}></Icon>
