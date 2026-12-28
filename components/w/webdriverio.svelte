<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gjtv5sbgh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="gjtv5sbgh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:webdriverio" {...props}></Icon>
