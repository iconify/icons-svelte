<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z1j3od-mj.css';
import '../../css/v/vswu71b9t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z1j3od-mj"/><path class="vswu71b9t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:calendar-arrow-up-filled" {...props}></Icon>
