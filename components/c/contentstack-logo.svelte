<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zp7c07-9u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zp7c07-9u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:contentstack-logo" {...props}></Icon>
