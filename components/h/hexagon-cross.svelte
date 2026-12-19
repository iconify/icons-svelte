<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mk2o_iebn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mk2o_iebn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-cross" {...props}></Icon>
