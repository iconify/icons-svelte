<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oc-06j5rw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oc-06j5rw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sun-moon" {...props}></Icon>
