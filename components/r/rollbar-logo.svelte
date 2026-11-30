<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kou1c8quq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kou1c8quq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rollbar-logo" {...props}></Icon>
