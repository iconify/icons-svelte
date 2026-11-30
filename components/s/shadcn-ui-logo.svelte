<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kegpaymxs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kegpaymxs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shadcn-ui-logo" {...props}></Icon>
