<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kun1wgzkh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="kun1wgzkh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:openshift" {...props}></Icon>
