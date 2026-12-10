<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y_6-ehbzw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="y_6-ehbzw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:maglane-light" {...props}></Icon>
