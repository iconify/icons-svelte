<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oazju8q0r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oazju8q0r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:reason-logo" {...props}></Icon>
