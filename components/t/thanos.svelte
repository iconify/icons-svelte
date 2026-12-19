<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y7776tbtz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="y7776tbtz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:thanos" {...props}></Icon>
