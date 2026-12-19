<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d6zg5lb0b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d6zg5lb0b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-merge-center" {...props}></Icon>
