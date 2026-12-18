<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hrpwsyatn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hrpwsyatn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:calendar-check" {...props}></Icon>
