<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rn6g0iajq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rn6g0iajq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:settings-2-filled" {...props}></Icon>
