<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ag6ueqbio.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ag6ueqbio"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-greater-than-or-equal" {...props}></Icon>
