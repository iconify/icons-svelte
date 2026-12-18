<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dh6t4qb2w.css';
import '../../css/t/t5msbbc_t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="dh6t4qb2w"/><path class="t5msbbc_t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cloud-sun-duo-solid" {...props}></Icon>
