<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u106jx6hk.css';
import '../../css/s/skcl65ydi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="u106jx6hk"/><path class="skcl65ydi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:gunkly-dark" {...props}></Icon>
