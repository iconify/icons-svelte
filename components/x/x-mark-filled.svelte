<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lybe5nrsj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lybe5nrsj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:x-mark-filled" {...props}></Icon>
