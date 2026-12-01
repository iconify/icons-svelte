<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nv362qijb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nv362qijb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:mood-annoyed-2-filled" {...props}></Icon>
