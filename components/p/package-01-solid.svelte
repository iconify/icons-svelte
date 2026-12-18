<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qwtbesbvl.css';
import '../../css/w/wolz1jbpp.css';
import '../../css/z/z5xsu19jp.css';
import '../../css/o/o08lehbgq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qwtbesbvl"/><path class="wolz1jbpp"/><path class="z5xsu19jp"/><path class="o08lehbgq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:package-01-solid" {...props}></Icon>
