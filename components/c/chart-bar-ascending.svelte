<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s_nxfbbxw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s_nxfbbxw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:chart-bar-ascending" {...props}></Icon>
