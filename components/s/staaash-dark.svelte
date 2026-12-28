<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gb3o92tnk.css';
import '../../css/q/q6tku1hla.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="gb3o92tnk"/><path class="q6tku1hla"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:staaash-dark" {...props}></Icon>
