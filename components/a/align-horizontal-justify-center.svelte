<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dqo91to9g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dqo91to9g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:align-horizontal-justify-center" {...props}></Icon>
