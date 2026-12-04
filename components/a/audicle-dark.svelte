<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/om0162bwa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="om0162bwa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:audicle-dark" {...props}></Icon>
