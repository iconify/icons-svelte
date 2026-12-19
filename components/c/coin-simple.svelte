<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o4c7yi1iu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o4c7yi1iu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:coin-simple" {...props}></Icon>
