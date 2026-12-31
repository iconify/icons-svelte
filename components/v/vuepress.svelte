<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bfc9jm1pj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="bfc9jm1pj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:vuepress" {...props}></Icon>
