<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j3dq9hz0w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j3dq9hz0w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:brand-claude" {...props}></Icon>
