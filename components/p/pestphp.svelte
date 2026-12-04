<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ox4aiibey.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ox4aiibey"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:pestphp" {...props}></Icon>
