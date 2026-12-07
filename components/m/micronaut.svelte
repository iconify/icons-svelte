<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uiorc164p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="uiorc164p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:micronaut" {...props}></Icon>
