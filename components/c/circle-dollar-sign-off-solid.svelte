<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ou4nydx9m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ou4nydx9m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:circle-dollar-sign-off-solid" {...props}></Icon>
