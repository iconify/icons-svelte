<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wc6xrhh7d.css';
import '../../css/b/bvuicll2u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="wc6xrhh7d"/><path class="bvuicll2u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:komprise-light" {...props}></Icon>
