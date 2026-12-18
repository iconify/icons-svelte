<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y7q_j3b9i.css';
import '../../css/g/g96cvn6eq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y7q_j3b9i"/><path class="g96cvn6eq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:map-pin-duo-solid" {...props}></Icon>
