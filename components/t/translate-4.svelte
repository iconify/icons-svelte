<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qu9oy5blr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qu9oy5blr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:translate-4" {...props}></Icon>
