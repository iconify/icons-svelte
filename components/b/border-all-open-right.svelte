<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r9ugerbcq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r9ugerbcq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:border-all-open-right" {...props}></Icon>
