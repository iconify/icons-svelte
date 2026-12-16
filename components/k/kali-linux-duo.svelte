<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/th8gklbso.css';
import '../../css/s/sx9ud3z6b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary th8gklbso"/><path class="primary sx9ud3z6b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:kali-linux-duo" {...props}></Icon>
