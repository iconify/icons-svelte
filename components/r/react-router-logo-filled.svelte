<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g9pp7zn9r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g9pp7zn9r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:react-router-logo-filled" {...props}></Icon>
