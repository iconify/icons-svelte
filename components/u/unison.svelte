<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jzri_ac8v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="jzri_ac8v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:unison" {...props}></Icon>
