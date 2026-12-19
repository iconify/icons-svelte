<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y91otqu2t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y91otqu2t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bezier-slow" {...props}></Icon>
