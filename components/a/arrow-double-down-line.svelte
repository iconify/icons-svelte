<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bjg7bpk1g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bjg7bpk1g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-double-down-line" {...props}></Icon>
