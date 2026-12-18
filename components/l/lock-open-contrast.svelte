<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cfhur-byf.css';
import '../../css/l/ltt_gznen.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cfhur-byf"/><path class="ltt_gznen"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:lock-open-contrast" {...props}></Icon>
