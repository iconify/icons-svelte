<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vx9ohv2pl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary vx9ohv2pl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:tide-rising-duotone" {...props}></Icon>
