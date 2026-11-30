<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jnmzp0qys.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jnmzp0qys"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:readme-logo-filled" {...props}></Icon>
