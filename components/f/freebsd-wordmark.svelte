<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wyhn-tb3g.css';
import '../../css/y/yn_top7jb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="wyhn-tb3g"/><path class="yn_top7jb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:freebsd-wordmark" {...props}></Icon>
