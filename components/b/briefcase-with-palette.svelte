<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yq_vi0b5a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="yq_vi0b5a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:briefcase-with-palette" {...props}></Icon>
