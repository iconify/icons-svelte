<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nwl9isn6i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nwl9isn6i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-border-sheet-all" {...props}></Icon>
