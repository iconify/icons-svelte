<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aq5e1qq8x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="aq5e1qq8x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clock-slash-fill" {...props}></Icon>
