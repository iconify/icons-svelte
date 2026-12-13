<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x6dk82bol.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="x6dk82bol"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:sonarqubeforide-wordmark" {...props}></Icon>
