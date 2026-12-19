<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/htnt8qz3g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="htnt8qz3g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:lock-dot-open" {...props}></Icon>
