<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z_w7jpbxb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z_w7jpbxb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:keyboard-enter" {...props}></Icon>
