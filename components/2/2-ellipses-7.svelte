<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/spml9tbfk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="spml9tbfk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:2-ellipses-7" {...props}></Icon>
