<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jp_5p0b_u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jp_5p0b_u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:elixir-logo" {...props}></Icon>
