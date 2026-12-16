<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yr1npjb-l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary yr1npjb-l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:lunar-node-duotone" {...props}></Icon>
