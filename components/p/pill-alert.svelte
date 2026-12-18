<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mo14efa3y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mo14efa3y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pill-alert" {...props}></Icon>
