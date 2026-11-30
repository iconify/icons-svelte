<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q0yoefbkw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q0yoefbkw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hono-logo" {...props}></Icon>
