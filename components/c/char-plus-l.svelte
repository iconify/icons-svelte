<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mdbw2slnr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mdbw2slnr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-plus-l" {...props}></Icon>
