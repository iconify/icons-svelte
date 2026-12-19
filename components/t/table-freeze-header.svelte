<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d-r9vlbve.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d-r9vlbve"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-freeze-header" {...props}></Icon>
