<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x0o2wu__g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x0o2wu__g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:redux-logo" {...props}></Icon>
