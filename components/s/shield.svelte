<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lu731inux.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lu731inux"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:shield" {...props}></Icon>
