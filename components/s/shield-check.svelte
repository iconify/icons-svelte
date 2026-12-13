<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kwsscpb6n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kwsscpb6n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:shield-check" {...props}></Icon>
