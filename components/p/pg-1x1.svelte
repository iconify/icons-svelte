<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/ma8j-bczz.css';
import '../../css/s/seax8p41b.css';
import '../../css/j/j4sivshkx.css';
import '../../css/s/s46teyb5y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ma8j-bczz"/><path class="seax8p41b"/><path class="j4sivshkx"/><path class="s46teyb5y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:pg-1x1" {...props}></Icon>
