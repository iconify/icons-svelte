<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/ql0ky36md.css';
import '../../css/c/cr5-4qbnm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ql0ky36md"/><path class="cr5-4qbnm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:delete-dustbin-01-contrast" {...props}></Icon>
