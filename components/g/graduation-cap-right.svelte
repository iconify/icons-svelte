<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q345v7bhv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q345v7bhv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:graduation-cap-right" {...props}></Icon>
