<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s_ty5t6xu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s_ty5t6xu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:starburst" {...props}></Icon>
