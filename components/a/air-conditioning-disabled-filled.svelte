<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gb9u9_mvw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gb9u9_mvw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:air-conditioning-disabled-filled" {...props}></Icon>
