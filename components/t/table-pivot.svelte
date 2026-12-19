<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i1ajrtbfc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i1ajrtbfc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-pivot" {...props}></Icon>
