<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uas-7gbrc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uas-7gbrc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:maximize-type-paragraph-character-bold" {...props}></Icon>
