<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mnhq4fvbk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mnhq4fvbk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-merge-cells-vert" {...props}></Icon>
