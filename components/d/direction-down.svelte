<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p--z_ib9r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p--z_ib9r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:direction-down" {...props}></Icon>
