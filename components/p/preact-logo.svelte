<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i6mpgrvkd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i6mpgrvkd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:preact-logo" {...props}></Icon>
