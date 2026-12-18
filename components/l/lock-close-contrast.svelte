<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cfhur-byf.css';
import '../../css/n/nzduolbwk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cfhur-byf"/><path class="nzduolbwk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:lock-close-contrast" {...props}></Icon>
