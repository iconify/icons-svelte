<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bwd07qb-q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bwd07qb-q primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:brain-off-duotone" {...props}></Icon>
