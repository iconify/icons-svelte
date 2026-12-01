<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tqgjhcbys.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tqgjhcbys"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:tax-euro-filled" {...props}></Icon>
