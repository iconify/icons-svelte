<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u3kajmbar.css';
import '../../css/p/pbze-1b8y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u3kajmbar"/><path class="pbze-1b8y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:3d-object-cube-duo-stroke" {...props}></Icon>
