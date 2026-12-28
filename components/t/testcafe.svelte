<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gqvl_fi6k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="gqvl_fi6k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:testcafe" {...props}></Icon>
