<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kc5shnbzk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kc5shnbzk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chevron-collapse-vertical" {...props}></Icon>
