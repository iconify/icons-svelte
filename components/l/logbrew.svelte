<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i-3l4zb7m.css';
import '../../css/f/f8102rb4e.css';
import '../../css/g/g8jguio3c.css';
import '../../css/t/txyo9db-q.css';
import '../../css/a/a90_5ibsa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":21,"height":21};
const content = `<path class="i-3l4zb7m"/><path class="f8102rb4e"/><path class="g8jguio3c"/><path class="txyo9db-q"/><path class="a90_5ibsa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:logbrew" {...props}></Icon>
