<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j0gp4xr9n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j0gp4xr9n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:lightbulb" {...props}></Icon>
