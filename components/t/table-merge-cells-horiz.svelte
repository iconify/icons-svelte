<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ab8r5xshp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ab8r5xshp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-merge-cells-horiz" {...props}></Icon>
