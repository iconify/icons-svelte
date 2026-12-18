<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zzv5kccjo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="zzv5kccjo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:calendar-check-solid" {...props}></Icon>
