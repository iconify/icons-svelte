<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ao_6a9jhm.css';
import '../../css/q/qsgvu3bql.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path clip-rule="evenodd" class="ao_6a9jhm"/><path class="qsgvu3bql"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qlementine-icons:light-bulb-16" {...props}></Icon>
