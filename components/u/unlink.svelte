<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/evza1x6xn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="evza1x6xn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:unlink" {...props}></Icon>
