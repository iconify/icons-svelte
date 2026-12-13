<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c2nx_6bwv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c2nx_6bwv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:shield-off" {...props}></Icon>
