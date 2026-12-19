<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oc_v4ebtt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oc_v4ebtt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-shield" {...props}></Icon>
