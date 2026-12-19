<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o37b-cw2g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o37b-cw2g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:broadcast" {...props}></Icon>
