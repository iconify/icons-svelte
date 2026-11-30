<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o0ofyo4ix.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o0ofyo4ix"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:type-on-path-solid" {...props}></Icon>
