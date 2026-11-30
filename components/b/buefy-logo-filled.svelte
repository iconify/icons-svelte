<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s0rdw9d0o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s0rdw9d0o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:buefy-logo-filled" {...props}></Icon>
