<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ekwp50hpp.css';
import '../../css/q/quy2pqb3y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ekwp50hpp"/><path class="quy2pqb3y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:webdriverio" {...props}></Icon>
