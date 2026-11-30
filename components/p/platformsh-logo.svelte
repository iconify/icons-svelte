<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u16r3kb8s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u16r3kb8s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:platformsh-logo" {...props}></Icon>
