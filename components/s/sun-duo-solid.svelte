<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gqr8eu--u.css';
import '../../css/e/eongcacdl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gqr8eu--u"/><path clip-rule="evenodd" class="eongcacdl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:sun-duo-solid" {...props}></Icon>
