<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rkysgceqk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rkysgceqk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:play" {...props}></Icon>
