<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d214weovy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d214weovy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:crown-outline" {...props}></Icon>
