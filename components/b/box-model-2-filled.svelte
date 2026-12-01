<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bqqb31bid.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bqqb31bid"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:box-model-2-filled" {...props}></Icon>
