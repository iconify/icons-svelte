<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q6o2_lyxj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary q6o2_lyxj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:git-branch-off-duotone" {...props}></Icon>
