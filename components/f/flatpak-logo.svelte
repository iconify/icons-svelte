<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b81b9o_go.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b81b9o_go"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:flatpak-logo" {...props}></Icon>
