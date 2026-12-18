<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/isofzsbvg.css';
import '../../css/j/jklh8gmqp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="isofzsbvg"/><path class="jklh8gmqp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:multiple-cross-cancel-circle-contrast" {...props}></Icon>
