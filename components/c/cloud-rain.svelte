<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lze7sq5sq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lze7sq5sq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:cloud-rain" {...props}></Icon>
